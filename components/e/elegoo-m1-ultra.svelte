<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3mgerb_c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l3mgerb_c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:elegoo-m1-ultra" {...props}></Icon>
