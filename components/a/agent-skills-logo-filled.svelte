<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ubsh4qbgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ubsh4qbgk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:agent-skills-logo-filled" {...props}></Icon>
