<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gdfgzr81b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gdfgzr81b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-right" {...props}></Icon>
