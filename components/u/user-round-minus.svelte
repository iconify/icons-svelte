<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hqam6-h6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hqam6-h6f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-minus" {...props}></Icon>
