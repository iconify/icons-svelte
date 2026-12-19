<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/htwl5bbfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="htwl5bbfz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gear-5" {...props}></Icon>
