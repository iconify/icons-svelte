<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qn5g44b7m.css';
import '../../css/u/uu9z8g9ru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qn5g44b7m"/><path class="uu9z8g9ru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:folder-duo-solid" {...props}></Icon>
