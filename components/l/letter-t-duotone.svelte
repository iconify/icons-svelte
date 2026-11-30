<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s5nimzbkn.css';
import '../../css/u/ucrz6ubjc.css';
import '../../css/e/ebfe2acus.css';
import '../../css/r/rdjfllbip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s5nimzbkn"/><path class="ucrz6ubjc"/><path class="ebfe2acus"/><path class="rdjfllbip"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-t-duotone" {...props}></Icon>
