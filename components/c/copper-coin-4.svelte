<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eqz57emjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eqz57emjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:copper-coin-4" {...props}></Icon>
