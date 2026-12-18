<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lnr803-jf.css';
import '../../css/o/owhquoecx.css';
import '../../css/u/um1d1qbjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lnr803-jf"/><path class="owhquoecx"/><path class="um1d1qbjl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:folder-search" {...props}></Icon>
