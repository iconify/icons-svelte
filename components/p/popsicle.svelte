<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hej5rsbyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hej5rsbyv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:popsicle" {...props}></Icon>
