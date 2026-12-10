<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b806p9bmj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="b806p9bmj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:money-bag" {...props}></Icon>
