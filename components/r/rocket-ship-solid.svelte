<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/biu570bmk.css';
import '../../css/q/qu3kj28zf.css';
import '../../css/y/yyax_gd7w.css';
import '../../css/v/v4zcpycnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="biu570bmk"/><path class="qu3kj28zf"/><path class="yyax_gd7w"/><path class="v4zcpycnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:rocket-ship-solid" {...props}></Icon>
