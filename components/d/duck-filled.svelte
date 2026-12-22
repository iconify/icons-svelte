<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dj02m_xxk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dj02m_xxk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:duck-filled" {...props}></Icon>
