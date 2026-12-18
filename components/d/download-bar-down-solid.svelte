<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a6iglpzow.css';
import '../../css/t/tloh6rb2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a6iglpzow"/><path class="tloh6rb2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-bar-down-solid" {...props}></Icon>
