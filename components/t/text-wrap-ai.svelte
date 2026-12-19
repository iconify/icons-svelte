<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t-85iu_4y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t-85iu_4y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-wrap-ai" {...props}></Icon>
