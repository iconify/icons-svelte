<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ztajx6bkd.css';
import '../../css/c/c_nsg19tw.css';
import '../../css/t/t1qbhcb_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ztajx6bkd"/><path class="c_nsg19tw"/><path class="t1qbhcb_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wheelchair-duo-stroke" {...props}></Icon>
