<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/na3_0kbyi.css';
import '../../css/v/viubcwhal.css';
import '../../css/u/urcq6ybwe.css';
import '../../css/p/pzv7wcsrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="na3_0kbyi"/><rect class="viubcwhal"/><circle class="urcq6ybwe"/><path class="pzv7wcsrz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lanyard" {...props}></Icon>
