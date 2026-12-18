<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2tzyprvm.css';
import '../../css/m/me9c2sbdo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2tzyprvm"/><path class="me9c2sbdo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:behance-duo-stroke" {...props}></Icon>
