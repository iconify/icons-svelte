<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywttkpgfq.css';
import '../../css/z/z_o5voskt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywttkpgfq"/><path clip-rule="evenodd" class="z_o5voskt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:credit-card-solid" {...props}></Icon>
