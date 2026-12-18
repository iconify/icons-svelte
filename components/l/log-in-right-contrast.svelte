<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/itgx46bso.css';
import '../../css/t/tgbpk-qjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="itgx46bso"/><path class="tgbpk-qjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-in-right-contrast" {...props}></Icon>
