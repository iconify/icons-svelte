<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tqqlhbbiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tqqlhbbiq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-down-up" {...props}></Icon>
