<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gtk88zuaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gtk88zuaf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-arrow-up" {...props}></Icon>
