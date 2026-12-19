<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fkmb8ybcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fkmb8ybcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-pause" {...props}></Icon>
