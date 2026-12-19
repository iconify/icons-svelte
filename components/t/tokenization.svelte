<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abii60bqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abii60bqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tokenization" {...props}></Icon>
