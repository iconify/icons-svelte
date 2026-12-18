<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fjnqu9-vo.css';
import '../../css/o/o-gn4eb9w.css';
import '../../css/t/tk24orb7h.css';
import '../../css/y/yle-khbyh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fjnqu9-vo"/><path class="o-gn4eb9w"/><path class="tk24orb7h"/><path class="yle-khbyh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shopping-cart-2" {...props}></Icon>
