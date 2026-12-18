<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rek90zbbt.css';
import '../../css/h/htb733bih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rek90zbbt"/><path class="htb733bih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-down-duo-stroke" {...props}></Icon>
