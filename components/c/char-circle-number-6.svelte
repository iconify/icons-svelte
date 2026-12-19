<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h-9xywfqz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h-9xywfqz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-6" {...props}></Icon>
