<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h0cj64tki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h0cj64tki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:truck-time" {...props}></Icon>
