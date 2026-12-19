<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dvm_f_b2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dvm_f_b2a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:door-open" {...props}></Icon>
