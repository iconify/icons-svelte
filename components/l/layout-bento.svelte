<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/t9nlojbqf.css';
import '../../css/n/n3ruv2bqm.css';
import '../../css/g/gfh-clbds.css';
import '../../css/u/ujzqgabrc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t9nlojbqf"/><path class="n3ruv2bqm"/><path class="gfh-clbds"/><path class="ujzqgabrc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:layout-bento" {...props}></Icon>
