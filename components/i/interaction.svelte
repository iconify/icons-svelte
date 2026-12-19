<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kpi_ckb4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kpi_ckb4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:interaction" {...props}></Icon>
