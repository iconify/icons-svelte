<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ef0030bqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ef0030bqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:api-2" {...props}></Icon>
