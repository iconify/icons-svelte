<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oe8acyvli.css';
import '../../css/j/jwsq_7b9l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oe8acyvli"/><path class="jwsq_7b9l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ball-football-duo-solid" {...props}></Icon>
