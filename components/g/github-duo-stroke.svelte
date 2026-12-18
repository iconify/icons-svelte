<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvrjvvryw.css';
import '../../css/g/g58jcsbws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvrjvvryw"/><path clip-rule="evenodd" class="g58jcsbws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:github-duo-stroke" {...props}></Icon>
