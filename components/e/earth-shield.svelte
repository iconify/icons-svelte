<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gbr0-o_dg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gbr0-o_dg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-shield" {...props}></Icon>
