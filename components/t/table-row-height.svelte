<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ozc63lq-p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ozc63lq-p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-row-height" {...props}></Icon>
