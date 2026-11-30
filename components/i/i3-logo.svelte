<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hrq-ug6mq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hrq-ug6mq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:i3-logo" {...props}></Icon>
