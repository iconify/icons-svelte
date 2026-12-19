<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lg6jphbpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lg6jphbpm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-wrap" {...props}></Icon>
