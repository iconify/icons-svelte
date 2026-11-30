<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/suoe8yq9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path transform="translate(6)" class="suoe8yq9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:speaker" {...props}></Icon>
