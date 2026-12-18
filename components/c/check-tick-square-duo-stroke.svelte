<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkfgyab7i.css';
import '../../css/w/wk2-h0bju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="wk2-h0bju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-duo-stroke" {...props}></Icon>
