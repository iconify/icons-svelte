<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uflyc_jgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uflyc_jgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-table-3" {...props}></Icon>
