<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ypmw-9byb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ypmw-9byb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:miro-logo-filled" {...props}></Icon>
