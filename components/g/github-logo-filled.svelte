<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zeq4flruk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zeq4flruk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:github-logo-filled" {...props}></Icon>
