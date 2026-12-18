<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/m/m79bzfmuj.css';
import '../../css/b/bxopm3bxo.css';
import '../../css/v/vn-jqvqsi.css';
import '../../css/z/zim5a8bql.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="m79bzfmuj"/><path class="bxopm3bxo"/></g><path class="vn-jqvqsi"/><path class="zim5a8bql"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:grid-dashboard-02-duo-solid" {...props}></Icon>
