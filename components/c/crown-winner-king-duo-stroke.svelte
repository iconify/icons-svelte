<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uov59hb0c.css';
import '../../css/g/gnwm0cbwn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uov59hb0c"/><path class="gnwm0cbwn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crown-winner-king-duo-stroke" {...props}></Icon>
