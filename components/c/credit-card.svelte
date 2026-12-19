<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vdd7etb6x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vdd7etb6x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:credit-card" {...props}></Icon>
