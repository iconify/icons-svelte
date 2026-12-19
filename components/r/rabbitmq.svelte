<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ltqhclbsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ltqhclbsc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rabbitmq" {...props}></Icon>
