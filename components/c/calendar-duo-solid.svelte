<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y90l3ubmy.css';
import '../../css/x/xsahmv0bi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y90l3ubmy"/><path class="xsahmv0bi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-duo-solid" {...props}></Icon>
