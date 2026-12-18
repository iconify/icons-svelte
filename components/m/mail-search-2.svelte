<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/f/fcay35dff.css';
import '../../css/x/xoltp0bnw.css';
import '../../css/e/edb_oob3e.css';
import '../../css/q/qfvkubzqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="fcay35dff"/><path class="xoltp0bnw"/><path class="edb_oob3e"/><path class="qfvkubzqf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-search-2" {...props}></Icon>
