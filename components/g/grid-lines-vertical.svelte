<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nsq7olb3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nsq7olb3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:grid-lines-vertical" {...props}></Icon>
