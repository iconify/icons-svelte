<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qs-wvlbou.css';
import '../../css/b/bx9bdebjz.css';
import '../../css/b/ba0raib7a.css';
import '../../css/x/xhxd1kq2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qs-wvlbou"/><path class="bx9bdebjz"/><path class="ba0raib7a"/><path class="xhxd1kq2z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-remove" {...props}></Icon>
