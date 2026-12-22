<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/ke5i9dbrq.css';
import '../../css/k/kbh_ifb6t.css';
import '../../css/z/zq68yibvd.css';
import '../../css/p/plznf9b1k.css';
import '../../css/m/mhvz9gb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="ke5i9dbrq"/><path class="kbh_ifb6t"/><path class="zq68yibvd"/><path class="plznf9b1k"/><path class="mhvz9gb_b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:text-quote" {...props}></Icon>
