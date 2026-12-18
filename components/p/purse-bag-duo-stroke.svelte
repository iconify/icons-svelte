<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ubtv0acof.css';
import '../../css/v/villgb22d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ubtv0acof"/><path class="villgb22d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:purse-bag-duo-stroke" {...props}></Icon>
