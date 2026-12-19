<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sg3jv5bjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sg3jv5bjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-clock" {...props}></Icon>
