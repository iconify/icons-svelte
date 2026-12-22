<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/agza9qevi.css';
import '../../css/v/v43gysxys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="agza9qevi"/><path class="v43gysxys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:clipboard-copy-filled" {...props}></Icon>
