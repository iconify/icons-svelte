<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/icx7urmqi.css';
import '../../css/l/lwwuplbao.css';
import '../../css/x/x1x329c4v.css';
import '../../css/o/o2t91_dtt.css';
import '../../css/n/nqb361khg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="icx7urmqi"/><path class="lwwuplbao"/><path class="x1x329c4v"/><path class="o2t91_dtt"/><path class="nqb361khg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-cart-check" {...props}></Icon>
