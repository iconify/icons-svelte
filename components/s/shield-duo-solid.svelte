<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tme-a3bop.css';
import '../../css/r/rwxp-rbkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tme-a3bop"/><path class="rwxp-rbkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-duo-solid" {...props}></Icon>
