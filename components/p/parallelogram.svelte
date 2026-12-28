<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nl4os6u8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nl4os6u8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:parallelogram" {...props}></Icon>
