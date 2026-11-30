<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pyxuho8ge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pyxuho8ge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kaniko-logo-filled" {...props}></Icon>
