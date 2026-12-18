<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3i3ylwyt.css';
import '../../css/o/ogt4isoby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z3i3ylwyt"/><path class="ogt4isoby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:battery-three-cell-duo-solid" {...props}></Icon>
