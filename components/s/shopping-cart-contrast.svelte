<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwwgusctl.css';
import '../../css/h/ha-r35bax.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwwgusctl"/><path class="ha-r35bax"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shopping-cart-contrast" {...props}></Icon>
