<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tkjmr3bog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tkjmr3bog"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-lightning-2" {...props}></Icon>
