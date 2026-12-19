<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/by_i_5eqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="by_i_5eqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-wifi" {...props}></Icon>
