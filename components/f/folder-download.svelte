<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-mmyxb2y.css';
import '../../css/k/k5ovv3t6p.css';
import '../../css/g/gknd3cbtc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b-mmyxb2y"/><path class="k5ovv3t6p"/><path class="gknd3cbtc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:folder-download" {...props}></Icon>
