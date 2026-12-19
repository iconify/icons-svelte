<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/da-llmbzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="da-llmbzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:metals" {...props}></Icon>
