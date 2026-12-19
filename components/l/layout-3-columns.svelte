<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxe7cwbob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxe7cwbob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-3-columns" {...props}></Icon>
