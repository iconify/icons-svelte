<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq-ejpbou.css';
import '../../css/q/qz1xbobcz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eq-ejpbou"/><path class="qz1xbobcz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:whatsapp-duo-stroke" {...props}></Icon>
