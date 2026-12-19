<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uk5_ccxbb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uk5_ccxbb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-up" {...props}></Icon>
