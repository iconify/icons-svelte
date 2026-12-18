<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajmb4acha.css';
import '../../css/k/kes5xqbrn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ajmb4acha"/><path class="kes5xqbrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-two-duo-solid" {...props}></Icon>
