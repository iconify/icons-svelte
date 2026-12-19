<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x0ojyg-mc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x0ojyg-mc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:bank-transfer" {...props}></Icon>
