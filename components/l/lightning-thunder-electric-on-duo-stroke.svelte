<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vuym1hbct.css';
import '../../css/v/vsjxmd40z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vuym1hbct"/><path class="vsjxmd40z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:lightning-thunder-electric-on-duo-stroke" {...props}></Icon>
