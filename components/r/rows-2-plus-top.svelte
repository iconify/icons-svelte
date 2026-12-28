<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qfci4kbqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qfci4kbqd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:rows-2-plus-top" {...props}></Icon>
