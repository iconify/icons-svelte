<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r94iic8gj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r94iic8gj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-grok" {...props}></Icon>
