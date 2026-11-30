<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jcbc7rpks.css';
import '../../css/e/ecv93tbzs.css';
import '../../css/d/de5sfacya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jcbc7rpks"/><path class="ecv93tbzs"/><path class="de5sfacya"/><path class="jcbc7rpks"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-code-duotone" {...props}></Icon>
