<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hsxf8zbcg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="hsxf8zbcg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-workspace-light" {...props}></Icon>
