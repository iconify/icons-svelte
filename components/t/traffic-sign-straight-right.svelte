<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f02_04n_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f02_04n_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-straight-right" {...props}></Icon>
