<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/exe34v-jr.css';
import '../../css/d/djb5aqbdv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="exe34v-jr"/><path class="djb5aqbdv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:package-question-mark-filled" {...props}></Icon>
