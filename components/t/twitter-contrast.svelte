<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hnyrtt1wy.css';
import '../../css/d/dbxxbsyiw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hnyrtt1wy"/><path class="dbxxbsyiw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:twitter-contrast" {...props}></Icon>
