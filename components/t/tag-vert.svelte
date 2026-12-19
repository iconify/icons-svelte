<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z79dadxrb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z79dadxrb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tag-vert" {...props}></Icon>
