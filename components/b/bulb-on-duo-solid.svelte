<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v4v20lblo.css';
import '../../css/b/b0b9fjnfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v4v20lblo"/><path class="b0b9fjnfl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bulb-on-duo-solid" {...props}></Icon>
