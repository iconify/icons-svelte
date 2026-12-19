<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sf7qaw7qy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sf7qaw7qy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:messages-square" {...props}></Icon>
