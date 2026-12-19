<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ru52b0sqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ru52b0sqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-equal" {...props}></Icon>
