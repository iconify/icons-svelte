<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/skrh55bab.css';
import '../../css/w/wwll47b6k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="skrh55bab"/><path class="wwll47b6k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:snowflake-duo-stroke" {...props}></Icon>
