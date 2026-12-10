<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqn3h5bvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="tqn3h5bvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-check-fill" {...props}></Icon>
