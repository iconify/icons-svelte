<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/npzmuzeuy.css';
import '../../css/x/xgzol_oxo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="npzmuzeuy"/><path class="xgzol_oxo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lightning-thunder-electric-on-contrast" {...props}></Icon>
