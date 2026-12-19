<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfdm01rzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfdm01rzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-grouped-column" {...props}></Icon>
