<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/i/iwfxqczxo.css';
import '../../css/i/ib-h-7b7s.css';
import '../../css/w/w9yz68-by.css';
import '../../css/m/mxy60jb5k.css';
import '../../css/n/nx8ep3uil.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="iwfxqczxo wm-shadow"/><path class="ib-h-7b7s wm-shadow"/><path class="w9yz68-by"/><path class="mxy60jb5k"/><path class="nx8ep3uil wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:shopping-cart-x" {...props}></Icon>
