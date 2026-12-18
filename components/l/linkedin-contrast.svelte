<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eyj8lb_tu.css';
import '../../css/t/tthpocfrn.css';
import '../../css/g/g2u6jhb3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eyj8lb_tu"/><path class="tthpocfrn"/><path class="g2u6jhb3s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:linkedin-contrast" {...props}></Icon>
