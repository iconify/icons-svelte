<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/p0rzoqbop.css';
import '../../css/s/sfa18c3wp.css';
import '../../css/f/fbaqombtw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="p0rzoqbop wm-shadow"/><path class="sfa18c3wp wm-shadow"/><path class="fbaqombtw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:fishing-rod" {...props}></Icon>
