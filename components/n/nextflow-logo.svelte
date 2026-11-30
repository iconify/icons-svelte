<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xgr40k-0q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xgr40k-0q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nextflow-logo" {...props}></Icon>
