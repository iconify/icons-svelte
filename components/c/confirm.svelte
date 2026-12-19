<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bcfx9acgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bcfx9acgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:confirm" {...props}></Icon>
