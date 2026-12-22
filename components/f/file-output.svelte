<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/d/d6fq131cb.css';
import '../../css/p/p_r5_u4jv.css';
import '../../css/k/kfup5-qlx.css';
import '../../css/k/kuq1hbb8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="d6fq131cb"/><path class="p_r5_u4jv"/><path class="kfup5-qlx"/><path class="kuq1hbb8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-output" {...props}></Icon>
