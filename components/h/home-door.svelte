<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kcea8wybb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kcea8wybb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-door" {...props}></Icon>
