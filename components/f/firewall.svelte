<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flbrdmblu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flbrdmblu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:firewall" {...props}></Icon>
