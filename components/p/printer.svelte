<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_9nq-c9h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_9nq-c9h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:printer" {...props}></Icon>
