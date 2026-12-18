<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d70xrgbyu.css';
import '../../css/v/vn-jqvqsi.css';
import '../../css/z/zim5a8bql.css';
import '../../css/e/eb7wzacyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d70xrgbyu"/><path class="vn-jqvqsi"/><path class="zim5a8bql"/><path class="eb7wzacyq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:grid-dashboard-02-solid" {...props}></Icon>
