<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k5wmb_bjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k5wmb_bjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:file-excel-filled" {...props}></Icon>
