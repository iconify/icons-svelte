<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k01b6gfvm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="k01b6gfvm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:shopping-bag-with-palette" {...props}></Icon>
