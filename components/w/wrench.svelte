<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uqo3rtzpw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uqo3rtzpw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:wrench" {...props}></Icon>
