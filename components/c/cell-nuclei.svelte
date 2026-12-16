<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bkwiiubbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="bkwiiubbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:cell-nuclei" {...props}></Icon>
