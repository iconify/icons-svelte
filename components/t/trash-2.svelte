<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6b3zxuqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6b3zxuqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:trash-2" {...props}></Icon>
