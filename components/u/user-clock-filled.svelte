<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mscisxwkl.css';
import '../../css/e/embmtob4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="mscisxwkl"/><path class="embmtob4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-clock-filled" {...props}></Icon>
