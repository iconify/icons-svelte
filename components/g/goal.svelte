<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o2wi-49tr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o2wi-49tr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:goal" {...props}></Icon>
