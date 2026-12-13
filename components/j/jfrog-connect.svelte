<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pp13ncc6i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pp13ncc6i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-connect" {...props}></Icon>
