<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/te1c5_bju.css';
import '../../css/d/diqasac-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="te1c5_bju"/><path class="diqasac-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:settings-01" {...props}></Icon>
